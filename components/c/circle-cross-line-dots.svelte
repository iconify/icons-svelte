<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c1go3nske.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c1go3nske"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-cross-line-dots" {...props}></Icon>

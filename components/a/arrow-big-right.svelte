<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7xd5-b8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7xd5-b8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:arrow-big-right" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tuhw6tzxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tuhw6tzxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-8" {...props}></Icon>

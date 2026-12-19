<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fiqa8vbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fiqa8vbso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-sigma" {...props}></Icon>

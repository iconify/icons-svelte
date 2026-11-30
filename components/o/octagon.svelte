<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xufgc6bzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xufgc6bzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:octagon" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/juus4dbtp.css';
import '../../css/l/lcwmnjbqk.css';
import '../../css/b/b34vusbjx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="juus4dbtp"/><path class="lcwmnjbqk"/><path class="b34vusbjx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layout-grid-stack-right-solid" {...props}></Icon>

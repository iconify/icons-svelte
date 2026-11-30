<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qzt9pcbuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qzt9pcbuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:esphome-logo-filled" {...props}></Icon>

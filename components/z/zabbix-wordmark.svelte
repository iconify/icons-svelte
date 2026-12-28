<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vq0ezxl8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vq0ezxl8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:zabbix-wordmark" {...props}></Icon>

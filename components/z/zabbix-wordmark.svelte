<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p3qs_nbnv.css';
import '../../css/a/awi98hbwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="p3qs_nbnv"/><path class="awi98hbwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:zabbix-wordmark" {...props}></Icon>

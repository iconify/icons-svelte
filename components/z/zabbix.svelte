<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abu03gmmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="abu03gmmt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:zabbix" {...props}></Icon>

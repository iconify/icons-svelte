<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gpj0-jbei.css';
import '../../css/p/p6lp08b6k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gpj0-jbei"/><path class="p6lp08b6k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:zabbix" {...props}></Icon>

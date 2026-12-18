<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y504--bgm.css';
import '../../css/y/y406hcs2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y504--bgm"/><line x1="7.5" x2="7.5" y1="16.25" y2="20.5"/><path class="y406hcs2c"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:firewall-off" {...props}></Icon>

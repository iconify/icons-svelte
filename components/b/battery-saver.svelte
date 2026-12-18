<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gb2mbhbgn.css';
import '../../css/u/uqoac3b9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gb2mbhbgn"/><path class="uqoac3b9m"/><line x1="7.5" x2="11" y1="15" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:battery-saver" {...props}></Icon>

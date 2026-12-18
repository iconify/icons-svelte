<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gsu2qlybr.css';
import '../../css/x/x5gx5bc2l.css';
import '../../css/w/wloke3byy.css';
import '../../css/m/m922chb1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gsu2qlybr"/><path class="x5gx5bc2l"/><path class="wloke3byy"/><path class="m922chb1l"/><line x1="9.75" x2="9.75" y1="11.5" y2="15.5"/><line x1="7.75" x2="11.75" y1="13.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bandage-roll" {...props}></Icon>

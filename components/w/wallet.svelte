<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g56tfebny.css';
import '../../css/q/qhhzdqb4g.css';
import '../../css/n/nlfqqub6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g56tfebny"/><path class="qhhzdqb4g"/><path class="nlfqqub6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j6aycsbta.css';
import '../../css/d/d7i6or1nf.css';
import '../../css/d/dfu7tjbzj.css';
import '../../css/i/iex945b7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j6aycsbta"/><circle class="d7i6or1nf"/><circle class="dfu7tjbzj"/><path class="iex945b7s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gps" {...props}></Icon>

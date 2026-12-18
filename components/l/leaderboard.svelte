<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtmxvpxrn.css';
import '../../css/l/l6nxqsb8e.css';
import '../../css/i/icwrx9c4g.css';
import '../../css/p/popslcc7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jtmxvpxrn"/><rect class="l6nxqsb8e"/><rect class="icwrx9c4g"/><path class="popslcc7d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:leaderboard" {...props}></Icon>

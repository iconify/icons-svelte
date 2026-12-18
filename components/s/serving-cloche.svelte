<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dqn71kdbk.css';
import '../../css/e/epjomkbdy.css';
import '../../css/j/j75ktgbph.css';
import '../../css/c/cvd_absso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dqn71kdbk"/><line x1="2.75" x2="21.25" y1="18.5" y2="18.5"/><path class="epjomkbdy"/><circle class="j75ktgbph"/><path class="cvd_absso"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:serving-cloche" {...props}></Icon>

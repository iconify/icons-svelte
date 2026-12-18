<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lqlx9abjh.css';
import '../../css/r/rszj7dbfm.css';
import '../../css/k/kji2bhbmy.css';
import '../../css/y/ya9quxlal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lqlx9abjh"/><circle class="rszj7dbfm"/><circle class="kji2bhbmy"/><path class="ya9quxlal"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:power-supply" {...props}></Icon>

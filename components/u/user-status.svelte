<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/aqg1kb5nj.css';
import '../../css/q/qmdat7cxz.css';
import '../../css/t/tjdodkbgk.css';
import '../../css/b/b2vzpybzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aqg1kb5nj"/><circle class="qmdat7cxz"/><path class="tjdodkbgk"/><circle class="b2vzpybzx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:user-status" {...props}></Icon>

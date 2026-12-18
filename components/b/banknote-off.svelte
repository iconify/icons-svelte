<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cx2z7cccz.css';
import '../../css/e/ez-0vibuq.css';
import '../../css/h/hzts-rb0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cx2z7cccz"/><circle class="ez-0vibuq"/><circle class="hzts-rb0q"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:banknote-off" {...props}></Icon>

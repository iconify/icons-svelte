<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qbm9ivblo.css';
import '../../css/k/klkzuyb8n.css';
import '../../css/a/ahudp3b3a.css';
import '../../css/n/niybcgcgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qbm9ivblo"/><path class="klkzuyb8n"/><circle class="ahudp3b3a"/><path class="niybcgcgj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:address-book" {...props}></Icon>

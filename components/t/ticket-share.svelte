<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xfwdj8b_f.css';
import '../../css/c/c9uapbcsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xfwdj8b_f"/><line x1="15" x2="15" y1="6" y2="7.5"/><path class="c9uapbcsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ticket-share" {...props}></Icon>

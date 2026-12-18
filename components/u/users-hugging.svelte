<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i95pqb_2q.css';
import '../../css/x/xqrfbfbgh.css';
import '../../css/w/wz172rbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i95pqb_2q"/><circle class="xqrfbfbgh"/><path class="wz172rbgq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:users-hugging" {...props}></Icon>

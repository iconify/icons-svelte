<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d207so45a.css';
import '../../css/o/oott5ibwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="d207so45a"/><line x1="4" x2="20" y1="12.5" y2="12.5"/><line x1="10" x2="14" y1="16.75" y2="16.75"/><path class="oott5ibwn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:delivery-bag" {...props}></Icon>

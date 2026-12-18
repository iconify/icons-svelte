<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dj7qlgt8a.css';
import '../../css/m/m8nbw6b_v.css';
import '../../css/t/t3cq-6bmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dj7qlgt8a"/><circle class="m8nbw6b_v"/><path class="t3cq-6bmu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:item-tracker" {...props}></Icon>

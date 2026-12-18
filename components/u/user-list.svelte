<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/eb-jj88gg.css';
import '../../css/y/yflyypbwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="eb-jj88gg"/><path class="yflyypbwn"/><line x1="16.5" x2="21" y1="7" y2="7"/><line x1="16.5" x2="21" y1="12" y2="12"/><line x1="16.5" x2="21" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:user-list" {...props}></Icon>

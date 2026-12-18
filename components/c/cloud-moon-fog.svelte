<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ic5f75rby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ic5f75rby"/><line x1="4.5" x2="16" y1="17.75" y2="17.75"/><line x1="9" x2="20.5" y1="21.25" y2="21.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-moon-fog" {...props}></Icon>

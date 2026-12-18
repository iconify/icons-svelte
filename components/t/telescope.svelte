<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hquge8bfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hquge8bfa"/><line x1="13.35" x2="7.5" y1="10.81" y2="20.75"/><line x1="13.35" x2="16.5" y1="10.81" y2="20.75"/><line x1="13.35" x2="13.35" y1="10.81" y2="20.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:telescope" {...props}></Icon>

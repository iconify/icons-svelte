<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fn3gou0xf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="17.5" x2="7" y1="19.5" y2="9"/><path class="fn3gou0xf"/><line x1="4" x2="20" y1="4.5" y2="4.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-up-left-to-line" {...props}></Icon>

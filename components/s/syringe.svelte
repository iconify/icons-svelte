<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oa2uwqb1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oa2uwqb1v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:syringe" {...props}></Icon>

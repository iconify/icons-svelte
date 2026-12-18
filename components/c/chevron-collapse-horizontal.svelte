<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5xljw75g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5xljw75g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-collapse-horizontal" {...props}></Icon>

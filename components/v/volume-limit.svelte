<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zwgm56dgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zwgm56dgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:volume-limit" {...props}></Icon>

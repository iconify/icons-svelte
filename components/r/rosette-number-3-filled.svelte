<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ydvf7sbml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ydvf7sbml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rosette-number-3-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n96f2ubcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n96f2ubcr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-swoosh" {...props}></Icon>

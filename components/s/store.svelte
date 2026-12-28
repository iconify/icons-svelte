<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wa-1vbbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wa-1vbbae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:store" {...props}></Icon>

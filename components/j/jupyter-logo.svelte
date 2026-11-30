<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iit4wccxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iit4wccxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jupyter-logo" {...props}></Icon>

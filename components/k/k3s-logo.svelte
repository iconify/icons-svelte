<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fhm_9qb1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fhm_9qb1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:k3s-logo" {...props}></Icon>

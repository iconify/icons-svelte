<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pj4--h28e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pj4--h28e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:alibaba-cloud-logo" {...props}></Icon>

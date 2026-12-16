<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utw8hlbvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="utw8hlbvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:fire-extinguisher-gloss" {...props}></Icon>

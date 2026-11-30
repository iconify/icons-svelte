<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y1atbu8or.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y1atbu8or"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dataiku-logo-filled" {...props}></Icon>

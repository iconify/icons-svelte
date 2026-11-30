<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mqe3vabbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mqe3vabbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sitecore-logo-filled" {...props}></Icon>

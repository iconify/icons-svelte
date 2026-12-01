<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/adl2enbjm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="adl2enbjm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:map-route-filled" {...props}></Icon>

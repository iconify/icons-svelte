<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atro18bgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atro18bgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asana-logo-filled" {...props}></Icon>

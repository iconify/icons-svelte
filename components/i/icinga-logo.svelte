<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3c-0jziu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c-0jziu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:icinga-logo" {...props}></Icon>

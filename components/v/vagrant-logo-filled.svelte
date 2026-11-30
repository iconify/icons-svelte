<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pip9o3jbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pip9o3jbt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vagrant-logo-filled" {...props}></Icon>

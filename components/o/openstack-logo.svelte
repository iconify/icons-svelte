<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccwce9aez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccwce9aez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openstack-logo" {...props}></Icon>

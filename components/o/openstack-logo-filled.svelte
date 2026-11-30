<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wor9703ed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wor9703ed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openstack-logo-filled" {...props}></Icon>

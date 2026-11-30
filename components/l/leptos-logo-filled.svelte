<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hh13_cbwl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hh13_cbwl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:leptos-logo-filled" {...props}></Icon>

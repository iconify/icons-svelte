<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xdkpg3wgy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xdkpg3wgy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jamstack-logo-filled" {...props}></Icon>

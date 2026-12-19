<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tkkbn6btw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tkkbn6btw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sidebar-top-close" {...props}></Icon>

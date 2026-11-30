<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jetibmbsm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jetibmbsm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudsmith-logo-filled" {...props}></Icon>

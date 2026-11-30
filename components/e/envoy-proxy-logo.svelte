<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s4ndk7t_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s4ndk7t_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:envoy-proxy-logo" {...props}></Icon>

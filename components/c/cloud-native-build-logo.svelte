<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqdzffb2s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqdzffb2s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloud-native-build-logo" {...props}></Icon>

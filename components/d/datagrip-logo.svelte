<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ttwghhbxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ttwghhbxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:datagrip-logo" {...props}></Icon>

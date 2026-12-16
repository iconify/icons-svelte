<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-_vdgqcm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-_vdgqcm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:hard-drive" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z0ncn7p3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z0ncn7p3d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-down-small" {...props}></Icon>

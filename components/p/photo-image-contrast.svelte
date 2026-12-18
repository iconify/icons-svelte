<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ruujnfj_x.css';
import '../../css/j/j-bu8sbyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ruujnfj_x"/><path class="j-bu8sbyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-contrast" {...props}></Icon>

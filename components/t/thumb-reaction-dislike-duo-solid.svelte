<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lcib_dojf.css';
import '../../css/d/d11k3yqae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lcib_dojf"/><path class="d11k3yqae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-dislike-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k8v2lwb_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k8v2lwb_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hexo-logo-filled" {...props}></Icon>

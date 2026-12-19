<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k8jf8_buc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k8jf8_buc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:steering-2" {...props}></Icon>

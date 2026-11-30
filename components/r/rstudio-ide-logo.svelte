<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kskb5ibvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kskb5ibvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rstudio-ide-logo" {...props}></Icon>

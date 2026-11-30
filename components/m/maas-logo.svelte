<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n3zdvll9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n3zdvll9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:maas-logo" {...props}></Icon>

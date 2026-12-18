<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bd8rbm5_g.css';
import '../../css/b/bqks6_cii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bd8rbm5_g"/><path class="bqks6_cii"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:printer-contrast" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iqpk_n8fq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iqpk_n8fq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:animejs-logo" {...props}></Icon>

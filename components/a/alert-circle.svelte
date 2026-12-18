<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2anybcjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2anybcjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-circle" {...props}></Icon>

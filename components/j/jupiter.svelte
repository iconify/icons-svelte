<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jxrz2ofrg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jxrz2ofrg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:jupiter" {...props}></Icon>

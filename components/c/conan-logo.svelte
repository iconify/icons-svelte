<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rn0n6jbvc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rn0n6jbvc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:conan-logo" {...props}></Icon>

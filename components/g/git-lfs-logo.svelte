<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dx05m2bip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dx05m2bip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-lfs-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/prq21sifz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="prq21sifz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zerotier-logo-filled" {...props}></Icon>

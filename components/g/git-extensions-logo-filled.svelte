<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bp2iptbix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bp2iptbix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-extensions-logo-filled" {...props}></Icon>

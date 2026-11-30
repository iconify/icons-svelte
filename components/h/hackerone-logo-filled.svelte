<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxzqa4bou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxzqa4bou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hackerone-logo-filled" {...props}></Icon>

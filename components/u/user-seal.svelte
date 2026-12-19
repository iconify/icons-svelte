<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nha-ki5vy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nha-ki5vy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-seal" {...props}></Icon>

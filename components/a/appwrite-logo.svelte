<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mexxeab-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mexxeab-p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appwrite-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i6jdm-a9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i6jdm-a9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hyper-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/izlv-o2hw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="izlv-o2hw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:yarn-logo" {...props}></Icon>

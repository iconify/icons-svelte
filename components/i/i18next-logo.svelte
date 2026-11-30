<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yq_ie3i2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yq_ie3i2n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:i18next-logo" {...props}></Icon>

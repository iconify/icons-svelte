<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/itaqozoll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="itaqozoll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:matomo-logo-filled" {...props}></Icon>

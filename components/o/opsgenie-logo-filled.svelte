<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pgg93ktym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pgg93ktym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:opsgenie-logo-filled" {...props}></Icon>

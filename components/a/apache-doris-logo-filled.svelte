<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ek6j4abjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ek6j4abjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-doris-logo-filled" {...props}></Icon>

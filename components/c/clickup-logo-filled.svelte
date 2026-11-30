<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/an2mto7ov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="an2mto7ov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clickup-logo-filled" {...props}></Icon>

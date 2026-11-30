<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g3lirh8-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g3lirh8-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:frappe-logo-filled" {...props}></Icon>

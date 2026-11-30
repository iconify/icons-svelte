<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/glr94rbjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="glr94rbjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:october-cms-logo-filled" {...props}></Icon>

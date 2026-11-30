<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_i9n_6hl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_i9n_6hl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:laravel-horizon-logo" {...props}></Icon>

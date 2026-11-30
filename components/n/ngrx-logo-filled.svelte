<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0tckublw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0tckublw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ngrx-logo-filled" {...props}></Icon>

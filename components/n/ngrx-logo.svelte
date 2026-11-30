<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ks97fefup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ks97fefup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ngrx-logo" {...props}></Icon>

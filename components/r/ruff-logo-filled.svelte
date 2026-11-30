<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qtaw_feqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qtaw_feqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruff-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uyi4w-bxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uyi4w-bxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lunacy-logo" {...props}></Icon>

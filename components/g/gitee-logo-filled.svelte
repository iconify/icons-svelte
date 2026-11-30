<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gytxbubrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gytxbubrw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gitee-logo-filled" {...props}></Icon>

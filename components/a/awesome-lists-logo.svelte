<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vcj1mg1en.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vcj1mg1en"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:awesome-lists-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzu5zh6_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzu5zh6_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-pencil-simple" {...props}></Icon>

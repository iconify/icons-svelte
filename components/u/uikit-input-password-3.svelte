<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g3f8jqbbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g3f8jqbbw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-input-password-3" {...props}></Icon>

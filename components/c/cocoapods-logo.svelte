<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ja4nsk-ur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ja4nsk-ur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cocoapods-logo" {...props}></Icon>

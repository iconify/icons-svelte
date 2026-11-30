<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zo7lulbku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zo7lulbku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:yolo-logo-filled" {...props}></Icon>

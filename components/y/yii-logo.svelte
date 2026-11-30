<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p0r5lbc6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p0r5lbc6f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:yii-logo" {...props}></Icon>

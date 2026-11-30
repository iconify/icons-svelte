<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/at5fl9yxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="at5fl9yxc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:celery-logo" {...props}></Icon>

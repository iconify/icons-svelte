<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s2zpldb4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s2zpldb4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mlflow-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l77cvgkov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l77cvgkov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tower-filled" {...props}></Icon>

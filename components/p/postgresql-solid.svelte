<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bo99n8b9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bo99n8b9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:postgresql-solid" {...props}></Icon>

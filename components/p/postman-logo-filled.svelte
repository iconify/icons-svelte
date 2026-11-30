<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mg6c3qb5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mg6c3qb5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:postman-logo-filled" {...props}></Icon>

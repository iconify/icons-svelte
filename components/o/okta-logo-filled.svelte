<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gbobgx0mk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gbobgx0mk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:okta-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kw359cc8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kw359cc8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hasura-logo-filled" {...props}></Icon>

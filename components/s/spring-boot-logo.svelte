<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_fbt8ytn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_fbt8ytn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spring-boot-logo" {...props}></Icon>

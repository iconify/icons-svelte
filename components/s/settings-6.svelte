<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ui3zn1a5i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ui3zn1a5i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:settings-6" {...props}></Icon>

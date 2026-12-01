<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yzo6olb5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yzo6olb5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brightness-2-filled" {...props}></Icon>

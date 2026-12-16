<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oae8gbbyv.css';
import '../../css/g/gqm-7lkpv.css';
import '../../css/b/bkeesv7pq.css';
import '../../css/h/h7ba-bb4d.css';
import '../../css/g/gqrvgzb2v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="oae8gbbyv"/><path class="gqm-7lkpv"/><path class="bkeesv7pq"/><path class="h7ba-bb4d"/><path class="gqrvgzb2v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:oscova-agents-dark" {...props}></Icon>
